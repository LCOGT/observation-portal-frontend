<template>
  <b-row>
    <b-col>
      <b-form inline class="p-1" @submit="onSubmit">
        <b-form-group id="input-group-proposal-active" label="Proposal is active:" label-for="input-proposal-active">
          <b-form-select id="input-proposal-active" v-model="queryParams.active" class="mx-1" :options="proposalActiveOptions" />
        </b-form-group>
        <b-form-group id="input-group-proposal-semester" label="Semester:" label-for="input-proposal-semester">
          <b-form-select id="input-proposal-semester" v-model="queryParams.semester" class="mx-1" :options="semesterOptions"></b-form-select>
        </b-form-group>
        <b-form-group id="input-group-proposal-tags" label="Tags:" label-for="input-proposal-tags">
          <b-form-select id="select-proposal-tags" v-model="selectedTags" class="mx-1" :options="tagOptions" multiple :select-size="tagsSelectSize" />
        </b-form-group>
        <b-button type="submit" class="mx-1" variant="outline-primary" :disabled="isBusy">Filter</b-button>
      </b-form>
      <b-table id="proposals-table" :items="data.results" :fields="fields" :busy="isBusy" show-empty striped responsive>
        <template v-slot:table-busy>
          <div class="text-center my-2"><i class="fa fa-spin fa-spinner" /> Loading...</div>
        </template>
        <template v-slot:empty>
          <slot name="empty">No proposals found.</slot>
        </template>
        <template v-slot:cell(id)="data">
          <router-link :to="{ name: 'proposalDetail', params: { id: data.item.id } }">{{ data.item.id }}</router-link>
        </template>
        <template v-slot:cell(pi)="data">
          <div v-for="pi in getPrincipleInvestigators(data.item)" :key="pi.username">
            {{ pi.username }}
          </div>
        </template>
        <template v-slot:cell(coi)="data">
          {{ getNumberOfCoInvestigators(data.item) }}
        </template>
      </b-table>
      <ocs-pagination
        v-if="!isBusy"
        table-id="proposals-table"
        :per-page="queryParams.limit"
        :total-rows="data.count"
        :current-page="currentPage"
        @pageChange="onPageChange"
        @limitChange="onLimitChange"
      ></ocs-pagination>
    </b-col>
  </b-row>
</template>
<script>
import $ from 'jquery';
import _ from 'lodash';
import { OCSMixin } from 'ocs-component-lib';

import { clearAndSetErrorsMixin } from '@/components/util/utilMixins.js';

export default {
  name: 'ProposalsTable',
  mixins: [OCSMixin.paginationAndFilteringMixin, clearAndSetErrorsMixin],
  props: {
    // When set, only proposals in this Science Collaboration Allocation are listed
    sca: {
      type: String,
      default: ''
    }
  },
  data: function() {
    return {
      semesters: { results: [], count: 0 },
      proposalActiveOptions: [
        { value: '', text: 'All' },
        { value: 'False', text: 'False' },
        { value: 'True', text: 'True' }
      ],
      tagOptions: [{ value: '', text: '-----' }],
      fields: [
        { key: 'id', label: 'Proposal' },
        { key: 'title', label: 'Title' },
        { key: 'pi', label: 'Principal Investigator' },
        { key: 'coi', label: 'Co-Investigators' }
      ]
    };
  },
  computed: {
    observationPortalApiUrl: function() {
      return this.$store.state.urls.observationPortalApi;
    },
    semesterOptions: function() {
      let options = [{ value: '', text: '--------' }];
      for (let semester of this.semesters.results) {
        options.push({ value: semester.id, text: semester.id });
      }
      return options;
    },
    selectedTags: {
      // The multi select represents the tags as strings in an array, but the observation portal
      // API expects a string with a commas separated list of tags
      get: function() {
        return _.split(this.queryParams.tags, ',');
      },
      set: function(newValue) {
        this.queryParams.tags = _.join(newValue, ',');
      }
    },
    tagsSelectSize: function() {
      return Math.min(this.tagOptions.length, 2);
    }
  },
  created: function() {
    this.getSemesters();
    this.getTagOptions();
  },
  methods: {
    initializeDataEndpoint: function() {
      // The SCA filter is part of the endpoint rather than the query params so that it stays out of the
      // page URL and cannot be changed from the filter form
      const endpoint = this.$store.state.urls.observationPortalApi + '/api/proposals/';
      return this.sca ? endpoint + '?sca=' + encodeURIComponent(this.sca) : endpoint;
    },
    initializeDefaultQueryParams: function() {
      const defaultQueryParams = {
        active: 'True',
        semester: '',
        tags: '',
        limit: 50,
        offset: 0
      };
      return defaultQueryParams;
    },
    getTagOptions: function() {
      $.ajax({
        url: this.observationPortalApiUrl + '/api/proposals/tags/'
      }).done(response => {
        let options = [{ value: '', text: '-----' }];
        for (let tag of response) {
          options.push({ value: tag, text: tag });
        }
        this.tagOptions = options;
      });
    },
    getSemesters: function() {
      let that = this;
      $.ajax({
        url: this.observationPortalApiUrl + '/api/semesters/?ordering=-start&limit=1000'
      }).done(function(response) {
        that.semesters = response;
      });
    },
    getPrincipleInvestigators: function(proposal) {
      return _.get(proposal, 'pis', []);
    },
    getNumberOfCoInvestigators: function(proposal) {
      return _.get(proposal, 'coi_count', 0);
    },
    onSuccessfulDataRetrieval: function() {
      this.clearErrors();
    },
    onErrorRetrievingData: function(response) {
      this.setErrorsOnFailedAJAXCall(response);
    }
  }
};
</script>
