<template>
  <ocs-data-loader :data-loaded="dataLoaded" :data-load-error="dataLoadError" :data-not-found="dataNotFound">
    <template v-slot:not-found>
      <not-found />
    </template>
    <b-row>
      <b-col>
        <b-row>
          <b-col md="8" cols="12">
            <h3>
              {{ data.id }} <small v-if="!details.isEditing" class="text-muted">{{ data.title }}</small>
            </h3>
            <template v-if="details.isEditing">
              <b-form-group id="input-group-proposal-title" label="Title" label-for="input-proposal-title">
                <b-form-input id="input-proposal-title" v-model="details.form.title" />
              </b-form-group>
              <b-form-group id="input-group-proposal-abstract" label="Abstract" label-for="textarea-proposal-abstract">
                <b-form-textarea id="textarea-proposal-abstract" v-model="details.form.abstract" rows="6" max-rows="20" />
              </b-form-group>
            </template>
            <p v-else v-katex:auto class="abstract">{{ data.abstract }}</p>
            <div class="mb-3">
              <template v-if="details.isEditing">
                <b-form-row>
                  <b-col sm="6">
                    <b-form-group id="input-group-proposal-tac-rank" label="TAC Rank" label-for="input-proposal-tac-rank">
                      <b-form-input id="input-proposal-tac-rank" v-model="details.form.tac_rank" type="number" min="0" step="1" number />
                    </b-form-group>
                  </b-col>
                  <b-col sm="6">
                    <b-form-group id="input-group-proposal-tac-priority" label="TAC Priority" label-for="input-proposal-tac-priority">
                      <b-form-input id="input-proposal-tac-priority" v-model="details.form.tac_priority" type="number" min="0" step="1" number />
                    </b-form-group>
                  </b-col>
                </b-form-row>
                <b-button variant="outline-primary" class="mr-1" :disabled="details.isBusy" @click="saveDetails">
                  <i class="fas fa-save"></i> Save Details
                </b-button>
                <b-button variant="outline-secondary" :disabled="details.isBusy" @click="details.isEditing = false">Cancel</b-button>
              </template>
              <template v-else>
                <div><span class="font-weight-bolder">TAC Rank:</span> {{ data.tac_rank }}</div>
                <div><span class="font-weight-bolder">TAC Priority:</span> {{ data.tac_priority }}</div>
                <b-button v-if="userCanModifyDetails" variant="outline-primary" class="mt-2" @click="startEditingDetails">
                  <i class="fas fa-edit"></i> Edit Details
                </b-button>
              </template>
            </div>
            <template v-if="principleInvestigators.length === 1">
              <span class="font-weight-bolder">
                Principal Investigator: {{ principleInvestigators[0].first_name }} {{ principleInvestigators[0].last_name }}
                <a :href="'mailto:' + principleInvestigators[0].email">{{ principleInvestigators[0].email }}</a>
              </span>
              <br />
              <br />
            </template>
            <template v-else>
              <span class="font-weight-bolder">
                Principal Investigators:
              </span>
              <ul>
                <li v-for="pi in principleInvestigators" :key="pi.username">
                  <span>{{ pi.first_name }} {{ pi.last_name }}</span> <a :href="'mailto:' + pi.email">{{ pi.email }}</a>
                </li>
              </ul>
              <br />
            </template>
          </b-col>
          <b-col md="4" cols="12">
            <template v-if="details.isEditing">
              <span class="font-weight-bolder">Proposal Tags</span>
              <b-form-tags v-model="details.form.tags" add-on-change no-outer-focus>
                <template v-slot="{ tags, inputAttrs, inputHandlers, disabled, removeTag }">
                  <div>
                    <b-form-tag
                      v-for="tag in tags"
                      :key="tag"
                      :title="tag"
                      :disabled="disabled"
                      variant="primary"
                      class="mr-1"
                      @remove="removeTag(tag)"
                    >
                      {{ tag }}
                    </b-form-tag>
                  </div>
                  <b-form-select
                    v-bind="inputAttrs"
                    :disabled="disabled || availableTagOptions.length === 0"
                    :options="availableTagOptions"
                    size="sm"
                    class="mt-1"
                    v-on="inputHandlers"
                  >
                    <template #first>
                      <option disabled value="">Add a tag...</option>
                    </template>
                  </b-form-select>
                </template>
              </b-form-tags>
              <br />
            </template>
            <template v-else-if="data.tags && data.tags.length > 0">
              <span class="font-weight-bolder">Proposal Tags</span>
              <div>
                <b-badge v-for="tag in data.tags" :key="tag" variant="primary" class="mr-1">{{ tag }}</b-badge>
              </div>
              <br />
            </template>
            <span class="font-weight-bolder"> Email Notifications </span>
            <sup
              v-b-tooltip="tooltipConfig"
              class="text-primary"
              title="If notifications are enabled, you will receive notifications whenever an observation for this proposal is completed. To enable notifications for all your proposals, go to your Profile page."
            >
              ?
            </sup>
            <b-form @submit="updateProposalNotification">
              <b-form-group id="checkbox-group-proposal-notification" label-for="checkbox-proposal-notification">
                <b-form-checkbox id="checkbox-proposal-notification" v-model="proposalNotification.enabled">
                  <span>Notifications enabled</span>
                </b-form-checkbox>
              </b-form-group>
              <b-button type="submit" variant="outline-primary" :disabled="proposalNotification.isBusy"
                ><i class="fas fa-save"></i> Save Preferences</b-button
              >
            </b-form>
            <br />
            <span class="font-weight-bolder">
              Observation Requests
            </span>
            <div>Total: {{ data.requestgroup_count }}</div>
            <ul>
              <li class="observation-requests-links">
                <b-link :to="{ name: 'home', query: { proposal: id } }" class="ml-1">View observation requests</b-link>
              </li>
              <li class="observation-requests-links">
                <b-link :href="archiveLink" target="_blank" variant="primary" class="pt-1 ml-1">View data on the LCO Science Archive</b-link>
              </li>
            </ul>
          </b-col>
        </b-row>
      </b-col>
    </b-row>
    <b-row>
      <hr class="w-100" />
      <template v-if="userCanManageMemberships">
        <b-col>
          <h4>
            Members
            <small>
              <b-link v-b-toggle.collapse-members href="#">
                <span class="when-open"><i class="fa fa-eye"></i></span>
                <span class="when-closed"><i class="fa fa-eye fa-eye-slash"></i></span>
              </b-link>
            </small>
          </h4>
        </b-col>
        <b-collapse id="collapse-members" class="w-100" visible>
          <b-col>
            <b-row>
              <b-col md="4" cols="12">
                <div class="mt-3">
                  Manage Global Hour Limit<sup
                    v-b-tooltip="tooltipConfig"
                    class="text-primary"
                    title="Use this form to set an hour limit, or remove the hour limit, for every co-investigator on the proposal."
                    >?</sup
                  >
                </div>
                <b-form @submit="setGlobalLimit" @reset="resetGlobalLimit">
                  <b-form-group id="input-group-global-time-limit" label-for="input-global-time-limit" label="Global Limit (Hours)" label-sr-only>
                    <b-form-input
                      id="input-global-time-limit"
                      v-model="globallimit.timeLimit"
                      type="number"
                      min="0"
                      step="0.01"
                      placeholder="Hours"
                      required
                    />
                  </b-form-group>
                  <b-button type="submit" variant="outline-primary" :disabled="globallimit.isBusy" class="mr-1">
                    Set Global Limit
                  </b-button>
                  <b-button type="reset" variant="outline-warning" :disabled="globallimit.isBusy">
                    Remove Limit
                  </b-button>
                </b-form>
              </b-col>
              <b-col md="4" cols="12" class="column-separator">
                <!-- TODO: Translate the title -->
                <div class="mt-3">Invite Members<sup v-b-tooltip="tooltipConfig" class="text-primary" :title="inviteMembersHelpText">?</sup></div>
                <invite-members-form
                  :proposal-id="id"
                  :can-manage-memberships="userCanManageMemberships"
                  @membersInvited="onMembersInvited"
                ></invite-members-form>
              </b-col>
              <b-col md="4" cols="12" class="column-separator">
                <!-- TODO: Translate this -->
                <div class="mt-3">Pending Invitations</div>
                <proposal-invitations
                  :key="proposalInvitationsListKey"
                  :can-manage-memberships="userCanManageMemberships"
                  :proposal-id="id"
                ></proposal-invitations>
              </b-col>
            </b-row>
            <br />
            <b-row>
              <b-col>
                <members-table
                  :key="membersTableKey"
                  :can-manage-memberships="userCanManageMemberships"
                  :can-remove-principal-investigators="userIsScaMembershipAdmin && principleInvestigators.length > 1"
                  :proposal-id="id"
                  :proposal-is-public="data.public"
                  @membershipRemoved="onMembershipRemoved"
                >
                </members-table>
              </b-col>
            </b-row>
          </b-col>
        </b-collapse>
      </template>
    </b-row>
    <b-row>
      <b-col>
        <template v-if="userIsCI">
          <h4>
            Co-Investigator Time Allocation
            <small>
              <b-link v-b-toggle.collapse-coi-time-allocation href="#">
                <span class="when-open"><i class="fa fa-eye"></i></span>
                <span class="when-closed"><i class="fa fa-eye fa-eye-slash"></i></span>
              </b-link>
            </small>
          </h4>
          <b-collapse id="collapse-coi-time-allocation" class="w-100" visible>
            <b-col v-if="coInvestigatorHasNoTimeLimit" md="9" class="mb-4">
              <span>
                {{ coInvestigatorTimeInformation.timeUsed | formatFloat(1) }} hours used. The Principal Investigator has not set a time limit for this
                Co-Investigator.
              </span>
            </b-col>
            <b-col v-else md="9">
              <span>
                {{ coInvestigatorTimeInformation.timeUsed | formatFloat(1) }} hours used /
                {{ coInvestigatorTimeInformation.timeLimit | formatFloat(1) }} hours allocated
              </span>
              <b-progress :max="coInvestigatorTimeInformation.timeLimit" class="mb-4">
                <b-progress-bar :value="coInvestigatorTimeInformation.timeUsed" />
              </b-progress>
            </b-col>
          </b-collapse>
        </template>
      </b-col>
    </b-row>
    <h2>Project Time Allocation</h2>
    <b-row>
      <b-col>
        <div class="table-responsive">
          <b-table id="time-allocation-table" :fields="['semester']" :items="timeAllocationsBySemesterAsList" responsive show-empty>
            <template #cell(semester)="row">
              <span class="font-weight-bold">Semester {{ row.item.semester }}</span>
              <span class="float-right">
                <b-link v-if="row.detailsShowing" class="px-1" @click="row.toggleDetails">
                  <i class="fas fa-angle-double-up fa-lg"></i>
                </b-link>
                <b-link v-else class="px-1" @click="row.toggleDetails">
                  <i class="fas fa-angle-double-down fa-lg"></i>
                </b-link>
              </span>
            </template>
            <template #empty>
              No time is allocated for this proposal.
            </template>
            <template #row-details="data">
              <div v-for="timeallocation in data.item.data" :key="timeallocation.id">
                <b-card header-tag="header" border-variant="light">
                  <template #header>
                    <span>
                      Instrument Type{{ timeallocation.instrument_types.length > 1 ? 's' : '' }}
                      {{ timeallocation.instrument_types.join(', ') }}
                    </span>
                    <b-button
                      v-if="
                        userCanModifyTimeAllocations &&
                          editableSemesterIds.includes(timeallocation.semester) &&
                          timeAllocationEdit.id !== timeallocation.id
                      "
                      variant="outline-primary"
                      size="sm"
                      class="float-right"
                      @click="startEditingTimeAllocation(timeallocation)"
                    >
                      <i class="fas fa-edit"></i> Edit Allocation
                    </b-button>
                  </template>
                  <b-form v-if="timeAllocationEdit.id === timeallocation.id" class="p-3" @submit.prevent="saveTimeAllocation">
                    <b-form-row>
                      <b-col v-for="allocationType in timeAllocationTypes" :key="allocationType.allocation" sm="6" lg="3">
                        <b-form-group :label="allocationType.label" :label-for="'input-' + allocationType.allocation + '-' + timeallocation.id">
                          <b-form-input
                            :id="'input-' + allocationType.allocation + '-' + timeallocation.id"
                            v-model="timeAllocationEdit.form[allocationType.allocation]"
                            type="number"
                            min="0"
                            step="any"
                            number
                            required
                          />
                          <template #description>{{ timeallocation[allocationType.used] | formatFloat(1) }} hours used</template>
                        </b-form-group>
                      </b-col>
                    </b-form-row>
                    <b-button type="submit" variant="outline-primary" class="mr-1" :disabled="timeAllocationEdit.isBusy">
                      <i class="fas fa-save"></i> Save Allocation
                    </b-button>
                    <b-button variant="outline-secondary" :disabled="timeAllocationEdit.isBusy" @click="timeAllocationEdit.id = null"
                      >Cancel</b-button
                    >
                  </b-form>
                  <b-list-group v-else flush>
                    <b-list-group-item v-if="timeallocation.std_allocation > 0">
                      <b-row v-if="timeallocation.std_allocation > 0">
                        <b-col md="3">Standard Hours</b-col>
                        <b-col md="9">
                          <span>
                            {{ timeallocation.std_time_used | formatFloat(1) }} used / {{ timeallocation.std_allocation | formatFloat(1) }} allocated
                          </span>
                          <b-progress :max="timeallocation.std_allocation">
                            <b-progress-bar :value="timeallocation.std_time_used" />
                          </b-progress>
                        </b-col>
                      </b-row>
                    </b-list-group-item>
                    <b-list-group-item v-if="timeallocation.tc_allocation > 0">
                      <b-row v-if="timeallocation.tc_allocation > 0">
                        <b-col md="3">Time Critical Hours</b-col>
                        <b-col md="9">
                          <span>
                            {{ timeallocation.tc_time_used | formatFloat(1) }} used / {{ timeallocation.tc_allocation | formatFloat(1) }} allocated
                          </span>
                          <b-progress class="progress-text" :max="timeallocation.tc_allocation">
                            <b-progress-bar :value="timeallocation.tc_time_used" />
                          </b-progress>
                        </b-col>
                      </b-row>
                    </b-list-group-item>
                    <b-list-group-item v-if="timeallocation.rr_allocation > 0">
                      <b-row v-if="timeallocation.rr_allocation > 0">
                        <b-col md="3">Rapid Response Hours</b-col>
                        <b-col md="9">
                          <span>
                            {{ timeallocation.rr_time_used | formatFloat(1) }} used / {{ timeallocation.rr_allocation | formatFloat(1) }} allocated
                          </span>
                          <b-progress :max="timeallocation.rr_allocation">
                            <b-progress-bar :value="timeallocation.rr_time_used" />
                          </b-progress>
                        </b-col>
                      </b-row>
                    </b-list-group-item>
                    <b-list-group-item v-if="timeallocation.realtime_allocation > 0">
                      <b-row>
                        <b-col md="3">Real Time Hours</b-col>
                        <b-col md="9">
                          <span>
                            {{ timeallocation.realtime_time_used | formatFloat(1) }} used /
                            {{ timeallocation.realtime_allocation | formatFloat(1) }} allocated
                          </span>
                          <b-progress :max="timeallocation.realtime_allocation">
                            <b-progress-bar :value="timeallocation.realtime_time_used" />
                          </b-progress>
                        </b-col>
                      </b-row>
                    </b-list-group-item>
                    <b-list-group-item>
                      <b-row>
                        <b-col md="3">IPP</b-col>
                        <b-col md="9">
                          <span>
                            Available: {{ timeallocation.ipp_time_available | formatFloat(1) }}, Limit:
                            {{ timeallocation.ipp_limit | formatFloat(1) }}
                          </span>
                        </b-col>
                      </b-row>
                    </b-list-group-item>
                  </b-list-group>
                </b-card>
              </div>
            </template>
          </b-table>
        </div>
      </b-col>
    </b-row>
  </ocs-data-loader>
</template>
<script>
import _ from 'lodash';
import $ from 'jquery';
import { OCSUtil, OCSMixin } from 'ocs-component-lib';

import { tooltipConfig } from '@/utils.js';
import NotFound from '@/components/NotFound.vue';
import MembersTable from '@/components/MembersTable.vue';
import ProposalInvitations from '@/components/ProposalInvitations.vue';
import InviteMembersForm from '@/components/InviteMembersForm.vue';

export default {
  name: 'ProposalDetail',
  filters: {
    formatFloat: function(value, precision) {
      return OCSUtil.formatFloat(value, precision);
    }
  },
  components: {
    MembersTable,
    ProposalInvitations,
    InviteMembersForm,
    NotFound
  },
  mixins: [OCSMixin.getDataMixin],
  props: {
    id: {
      type: String,
      required: true
    }
  },
  data: function() {
    return {
      inviteMembersHelpText:
        'Invite co-investigators or principal investigators by entering their email address below, selecting their role, and clicking "invite". ' +
        'If you would like to add multiple addresses at once, enter them below, comma separated. ' +
        'If the user is already registered with LCO, they will be added to this proposal. If not, they will be invited. ' +
        'Invited users who already have an account under a different email address can use the link in their invitation email to join with that account.',
      tooltipConfig: tooltipConfig,
      // Changing this key forces a reload of the members table
      membersTableKey: 0,
      // Changing this key forces a reload of the pending invitations list
      proposalInvitationsListKey: 0,
      proposalNotification: {
        enabled: false,
        isBusy: false
      },
      details: {
        isEditing: false,
        isBusy: false,
        form: {}
      },
      tagOptions: [],
      timeAllocationTypes: [
        { label: 'Standard Hours', allocation: 'std_allocation', used: 'std_time_used' },
        { label: 'Time Critical Hours', allocation: 'tc_allocation', used: 'tc_time_used' },
        { label: 'Rapid Response Hours', allocation: 'rr_allocation', used: 'rr_time_used' },
        { label: 'Real Time Hours', allocation: 'realtime_allocation', used: 'realtime_time_used' }
      ],
      timeAllocationEdit: {
        id: null,
        isBusy: false,
        form: {}
      },
      // Semesters that have not yet ended, which are the only ones whose time allocations can be modified
      editableSemesterIds: [],
      globallimit: {
        timeLimit: null,
        isBusy: false
      },
      deleteMembership: {
        isBusy: false
      },
      coInvestigatorTimeInformation: {
        timeUsed: 0,
        timeLimit: 0,
        role: ''
      }
    };
  },
  computed: {
    observationPortalApiUrl: function() {
      return this.$store.state.urls.observationPortalApi;
    },
    archiveLink: function() {
      return this.$store.state.urls.archiveClient + '?proposal_id=' + this.id;
    },
    principleInvestigators: function() {
      return _.get(this.data, 'pis', []);
    },
    userIsPI: function() {
      for (let pi of this.principleInvestigators) {
        if (pi.username === this.$store.state.profile.username) {
          return true;
        }
      }
      return false;
    },
    administeredSca: function() {
      // The Science Collaboration Allocation the user is the admin of, if this proposal is in it
      const sca = _.get(this.$store.state.profile, ['profile', 'sciencecollaborationallocation']) || {};
      return sca.id === this.data.sca ? sca : {};
    },
    userIsScaMembershipAdmin: function() {
      return Boolean(this.administeredSca.can_modify_memberships);
    },
    userCanManageMemberships: function() {
      return Boolean(this.$store.state.profile.is_staff || this.userIsPI || this.userIsScaMembershipAdmin);
    },
    userCanModifyDetails: function() {
      return Boolean(this.$store.state.profile.is_staff || this.administeredSca.can_modify_proposal_details);
    },
    userCanModifyTimeAllocations: function() {
      return Boolean(this.$store.state.profile.is_staff || this.administeredSca.can_modify_time_allocations);
    },
    availableTagOptions: function() {
      return _.difference(this.tagOptions, this.details.form.tags);
    },
    userIsCI: function() {
      return this.coInvestigatorTimeInformation.role === 'CI' ? true : false;
    },
    coInvestigatorHasNoTimeLimit: function() {
      return this.coInvestigatorTimeInformation.timeLimit < 0 ? true : false;
    },
    timeAllocationsBySemesterAsList: function() {
      let groupedTimeAllocationsBySemester = _.groupBy(this.data.timeallocation_set, 'semester');
      let groupedTimeAllocationsBySemesterAsList = [];
      for (let semester in groupedTimeAllocationsBySemester) {
        groupedTimeAllocationsBySemesterAsList.push({
          semester: semester,
          data: groupedTimeAllocationsBySemester[semester]
        });
      }
      // The time allocations of the first semester displayed should initially be expanded
      if (groupedTimeAllocationsBySemesterAsList.length > 0) {
        groupedTimeAllocationsBySemesterAsList[0]['_showDetails'] = true;
      }
      return groupedTimeAllocationsBySemesterAsList;
    }
  },
  created: function() {
    if (this.$store.state.profile.proposal_notifications.indexOf(this.id) > -1) {
      this.proposalNotification.enabled = true;
    }
    $.ajax({
      url: this.observationPortalApiUrl + '/api/memberships/',
      data: { proposal: this.id, username_exact: this.$store.state.profile.username, role: 'CI' }
    }).done(response => {
      const membership = response.results[0];
      if (membership) {
        // A negative time limit means no limit, otherwise convert from seconds to hours, and round to the nearest tenth of an hour
        this.coInvestigatorTimeInformation.timeLimit = membership.time_limit < 0 ? -1 : Math.round((membership.time_limit / 3600) * 10) / 10;
        this.coInvestigatorTimeInformation.timeUsed = Math.round((membership.time_used_by_user / 3600) * 10) / 10;
        this.coInvestigatorTimeInformation.role = 'CI';
      }
    });
  },
  methods: {
    initializeDataEndpoint: function() {
      return this.$store.state.urls.observationPortalApi + '/api/proposals/' + this.id + '/';
    },
    onSuccessfulRetrieval: function() {
      // Whether the user can modify time allocations depends on the proposal's SCA, so must wait for the proposal to load
      if (this.userCanModifyTimeAllocations) {
        $.ajax({
          url: this.observationPortalApiUrl + '/api/semesters/',
          data: { end_gt: new Date().toISOString(), limit: 1000 }
        }).done(response => {
          this.editableSemesterIds = _.map(response.results, 'id');
        });
      }
    },
    clearMessages: function() {
      this.$store.commit('clearAllMessages');
    },
    startEditingDetails: function() {
      this.details.form = _.cloneDeep(_.pick(this.data, ['title', 'abstract', 'tags', 'tac_rank', 'tac_priority']));
      this.details.isEditing = true;
      $.ajax({
        url: this.observationPortalApiUrl + '/api/proposals/tags/'
      }).done(response => {
        this.tagOptions = response;
      });
    },
    saveDetails: function() {
      this.clearMessages();
      this.details.isBusy = true;
      $.ajax({
        method: 'PATCH',
        url: this.dataEndpoint,
        data: JSON.stringify(this.details.form),
        contentType: 'application/json'
      })
        .done(response => {
          this.data = response;
          this.details.isEditing = false;
          this.$store.commit('addMessage', { text: 'Proposal details saved', variant: 'success' });
        })
        .fail(response => {
          if (response.status === 400) {
            for (let field in response.responseJSON) {
              this.$store.commit('addMessage', { text: field + ': ' + _.join(response.responseJSON[field], ' '), variant: 'danger' });
            }
          } else {
            this.$store.commit('addMessage', { text: 'There was a problem saving the proposal details, please try again', variant: 'danger' });
          }
        })
        .always(() => {
          this.details.isBusy = false;
        });
    },
    startEditingTimeAllocation: function(timeallocation) {
      this.timeAllocationEdit.form = _.pick(timeallocation, _.map(this.timeAllocationTypes, 'allocation'));
      this.timeAllocationEdit.id = timeallocation.id;
    },
    saveTimeAllocation: function() {
      this.clearMessages();
      this.timeAllocationEdit.isBusy = true;
      $.ajax({
        method: 'PATCH',
        url: this.observationPortalApiUrl + '/api/timeallocations/' + this.timeAllocationEdit.id + '/',
        data: JSON.stringify(this.timeAllocationEdit.form),
        contentType: 'application/json'
      })
        .done(response => {
          // Update in place so the semester groupings are not rebuilt, which would collapse the expanded semesters
          Object.assign(_.find(this.data.timeallocation_set, { id: response.id }), response);
          this.timeAllocationEdit.id = null;
          this.$store.commit('addMessage', { text: 'Time allocation saved', variant: 'success' });
        })
        .fail(response => {
          if (response.status === 400) {
            for (let field in response.responseJSON) {
              this.$store.commit('addMessage', { text: field + ': ' + _.join(response.responseJSON[field], ' '), variant: 'danger' });
            }
          } else {
            this.$store.commit('addMessage', { text: 'There was a problem saving the time allocation, please try again', variant: 'danger' });
          }
        })
        .always(() => {
          this.timeAllocationEdit.isBusy = false;
        });
    },
    updateProposalNotification: function(evt) {
      evt.preventDefault();
      this.clearMessages();
      this.proposalNotification.isBusy = true;
      let that = this;
      $.ajax({
        method: 'POST',
        url: this.observationPortalApiUrl + '/api/proposals/' + this.id + '/notification/',
        data: { enabled: this.proposalNotification.enabled }
      })
        .done(function(response) {
          that.$store.dispatch('getProfileData');
          that.$store.commit('addMessage', { text: response.message, variant: 'success' });
        })
        .fail(function() {
          that.$store.commit('addMessage', { text: 'There was a problem updating your proposal notification, please try again', variant: 'danger' });
        })
        .always(function() {
          that.proposalNotification.isBusy = false;
        });
    },
    setGlobalMembershipLimit: function(timeLimitHours) {
      this.clearMessages();
      this.globallimit.isBusy = true;
      let that = this;
      $.ajax({
        method: 'POST',
        url: this.observationPortalApiUrl + '/api/proposals/' + this.id + '/globallimit/',
        data: { time_limit_hours: timeLimitHours }
      })
        .done(function(response) {
          that.$store.commit('addMessage', { text: response.message, variant: 'success' });
          that.reloadMembersTable();
        })
        .fail(function(response) {
          if (response.status === 400) {
            that.$store.commit('addMessage', { text: 'Please enter a valid limit', variant: 'danger' });
          } else if (response.status === 403) {
            // This should never actually happen given that only users who can manage memberships are shown the forms to update the limits
            that.$store.commit('addMessage', { text: 'You do not have permission to update limits', variant: 'danger' });
          } else {
            that.$store.commit('addMessage', { text: 'There was a problem updating the global limit, please try again', variant: 'danger' });
          }
        })
        .always(function() {
          that.globallimit.isBusy = false;
        });
    },
    reloadMembersTable: function() {
      this.membersTableKey += 1;
    },
    reloadProposalInvitationsList: function() {
      this.proposalInvitationsListKey += 1;
    },
    onMembersInvited: function(role) {
      this.reloadMembersTable();
      this.reloadProposalInvitationsList();
      // Registered users are added as members immediately, but the response does not say which of the emails those were,
      // so reload the principal investigators without the data loader replacing the page while loading
      if (role === 'PI') {
        $.ajax({
          url: this.dataEndpoint
        }).done(response => {
          this.data = response;
        });
      }
    },
    onMembershipRemoved: function(membership) {
      if (membership.role === 'PI') {
        this.data.pis = _.reject(this.data.pis, { username: membership.username });
      }
    },
    setGlobalLimit: function(evt) {
      evt.preventDefault();
      this.setGlobalMembershipLimit(this.globallimit.timeLimit);
      this.globallimit.timeLimit = null;
    },
    resetGlobalLimit: function(evt) {
      evt.preventDefault();
      // A negative number means no limit
      this.setGlobalMembershipLimit(-1);
      this.globallimit.timeLimit = null;
    }
  }
};
</script>
<style scoped>
/* Control what is displayed when toggle is open vs. closed */
.collapsed > .when-open,
.not-collapsed > .when-closed {
  display: none;
}
h4 {
  padding-top: 0.7em;
  padding-bottom: 0.4em;
}
ul {
  padding-inline-start: 0;
}
li {
  list-style: none;
}
li.observation-requests-links::before {
  content: '\00BB';
}
/* Only separate the columns when they are side by side, from the md breakpoint up */
@media (min-width: 768px) {
  .column-separator {
    border-left: 1px solid #dee2e6;
  }
}
</style>
<style>
#time-allocation-table > thead {
  display: none;
}
#time-allocation-table > tbody > tr > td {
  padding-left: 0px;
  padding-right: 0px;
}
</style>
